.. file-id: 17843
.. generated: 2025-11-06T03:45:04.241910Z

Directive Stress Suite
======================

.. code-block:: toml

    a = 1
b = 2

.. separator: 3

.. admonition:: Note

    Curabitur sodales ligula in libero.
Vestibulum ante ipsum primis in faucibus orci luctus et ultrices.
Curabitur sodales ligula in libero.
.. image:: /images/example_6.png
    :alt: example
    :align: left
    :width: 240px
.. note::

    Mauris massa. Vestibulum lacinia arcu eget nulla.
Fusce nec tellus sed augue semper porta.
Duis sagittis ipsum. Praesent mauris.
.. admonition:: Note

    Integer nec odio. Praesent libero. Sed cursus ante dapibus diam.
Duis sagittis ipsum. Praesent mauris.

.. separator: 6

.. note::
    First line.
    Second line.
Paragraph immediately without blank line
.. figure:: /images/fig_23.png
    :align: center
    :width: 480px

    Caption with *emphasis*.
.. admonition:: python
    :unknown-opt: foo
    :width 240px
    :align=left
    :alt: sample

    Content with misconfigured options.

.. separator: 2

.. XXX::
    option1: value
   bad_indent_option: oops

    Body text but options are malformed.
.. note::
    First line.
    Second line.
Paragraph immediately without blank line

.. separator: 4

.. code-block:: yaml

    key: value
.. code-block:: rust

    fn main() { println!("hello"); }
.. code-block:: json

    { "k": "v" }
.. code-block:: python
print('no indent under code-block')

.. separator: 5

.. code-block:: json

    { "k": "v" }
.. figure:: /images/x.png
    :width: 200px
  Caption has wrong indent

.. separator: 2

.. code-block:: bash

    echo hello
.. code-block:: text

    console.log("hello")

.. separator: 1

.. figure:: /images/fig_32.png
    :align: right
    :width: 480px

    Caption with :code:`inline`.
.. figure:: /images/fig_99.png
    :align: right
    :width: 240px

    Caption with *emphasis*.
.. figure:: /images/fig_15.png
    :align: right
    :width: 240px

    Test only.
.. code-block:: python
print('no indent under code-block')
.. admonition:: Heads up

    Fusce nec tellus sed augue semper porta.
Integer nec odio. Praesent libero. Sed cursus ante dapibus diam.
Integer nec odio. Praesent libero. Sed cursus ante dapibus diam.
.. image:: 
    :unknown-opt: foo
    :width 240px
    :align=left
    :alt: sample

    Content with misconfigured options.
.. figure:: /images/fig_76.png
    :align: center
    :width: 50%

    Caption with :code:`inline`.
.. no_such::
    option1: value
   bad_indent_option: oops

    Body text but options are malformed.
.. figure:: /images/fig_31.png
    :align: left
    :width: 120px

    Caption with :code:`inline`.
.. image:: /images/example_1.png
    :alt: example
    :align: center
    :width: 120px
.. invalid-directive::
    option1: value
   bad_indent_option: oops

    Body text but options are malformed.
.. figure:: /images/fig_65.png
    :align: left
    :width: 75%

    Caption with *emphasis*.
.. admonition:: Note

    Curabitur sodales ligula in libero.
.. admonition:: python
    :unknown-opt: foo
    :width 240px
    :align=left
    :alt: sample

    Content with misconfigured options.
.. code-block:: python
    :unknown-opt: foo
    :width 240px
    :align=left
    :alt: sample

    Content with misconfigured options.
.. image:: /images/example_9.png
    :alt: example
    :align: center
    :width: 240px
.. ???::
    option1: value
   bad_indent_option: oops

    Body text but options are malformed.

.. separator: 5

.. figure:: /images/fig_54.png
    :align: center
    :width: 480px

    Performance case.
.. note::

    Integer nec odio. Praesent libero. Sed cursus ante dapibus diam.
.. code-block:: text

    console.log("hello")
.. note::

    Vestibulum ante ipsum primis in faucibus orci luctus et ultrices.
.. invalid-directive::
    option1: value
