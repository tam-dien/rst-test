.. file-id: 65340
.. generated: 2025-11-06T03:45:13.586542Z

Directive Stress Suite
======================

.. note::
    First line.
    Second line.
Paragraph immediately without blank line
.. code-block:: json

    { "k": "v" }
.. invalid-directive::
    option1: value
   bad_indent_option: oops

    Body text but options are malformed.

.. separator: 3

.. note::

    Curabitur sodales ligula in libero.
Vestibulum ante ipsum primis in faucibus orci luctus et ultrices.
Curabitur sodales ligula in libero.

.. separator: 7

.. figure:: /images/fig_80.png
    :align: left
    :width: 75%

    Demo figure.

.. separator: 7

.. figure:: /images/fig_67.png
    :align: center
    :width: 480px

    Test only.
.. figure:: /images/x.png
    :width: 200px
  Caption has wrong indent
.. code-block:: json

    { "k": "v" }
.. image:: /images/example_2.png
    :alt: icon
    :align: right
    :width: 480px

.. separator: 10

.. bad123::
    option1: value
   bad_indent_option: oops

    Body text but options are malformed.

.. separator: 3

.. figure:: /images/fig_73.png
    :align: right
    :width: 50%

    Performance case.
.. figure:: /images/x.png
    :width: 200px
  Caption has wrong indent
.. code-block:: 
    :unknown-opt: foo
    :width 240px
    :align=left
    :alt: sample

    Content with misconfigured options.
.. image:: /images/example_9.png
    :alt: example
    :align: center
    :width: 480px
.. note::

    Mauris massa. Vestibulum lacinia arcu eget nulla.
Mauris massa. Vestibulum lacinia arcu eget nulla.
.. code-block:: yaml

    key: value
.. note::
    First line.
    Second line.
Paragraph immediately without blank line
.. admonition:: Important

    Curabitur sodales ligula in libero.

.. separator: 5

.. figure:: /images/x.png
    :width: 200px
  Caption has wrong indent
.. admonition:: 
    :unknown-opt: foo
    :width 240px
    :align=left
    :alt: sample

    Content with misconfigured options.
.. bad123::
    option1: value
   bad_indent_option: oops

    Body text but options are malformed.
.. note::
    First line.
    Second line.
Paragraph immediately without blank line
.. admonition:: Warning

    Fusce nec tellus sed augue semper porta.

.. separator: 4

.. figure:: /images/x.png
    :width: 200px
  Caption has wrong indent
.. figure:: /images/fig_60.png
    :align: right
    :width: 240px

    Caption with *emphasis*.
.. note::
    First line.
    Second line.
Paragraph immediately without blank line
.. code-block:: bash

    echo hello
.. code-block:: json

    { "k": "v" }

.. separator: 3

.. code-block:: rust

    fn main() { println!("hello"); }
.. code-block:: /images/x.png
    :unknown-opt: foo
    :width 240px
    :align=left
    :alt: sample

    Content with misconfigured options.
.. XXX::
    option1: value
   bad_indent_option: oops

    Body text but options are malformed.
.. image:: /images/example_8.png
    :alt: diagram
    :align: right
    :width: 120px
.. admonition:: Important

    Curabitur sodales ligula in libero.
.. note::

    Integer nec odio. Praesent libero. Sed cursus ante dapibus diam.
.. image:: /images/example_8.png
    :alt: figure
    :align: center
    :width: 75%
.. figure:: /images/fig_89.png
    :align: right
    :width: 480px

    Caption with :code:`inline`.
.. admonition:: Note

    Lorem ipsum dolor sit amet, consectetur adipiscing elit.
.. code-block:: python
print('no indent under code-block')

.. separator: 8

.. code-block:: python
print('no indent under code-block')
.. note::

    Vestibulum ante ipsum primis in faucibus orci luctus et ultrices.
.. XXX::
    option1: value
   bad_indent_option: oops

    Body text but options are malformed.
.. admonition:: Note

    Mauris massa. Vestibulum lacinia arcu eget nulla.
