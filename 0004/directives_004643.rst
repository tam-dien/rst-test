.. file-id: 4643
.. generated: 2025-11-06T03:45:01.804101Z

Directive Stress Suite
======================

.. code-block:: python
print('no indent under code-block')
.. admonition:: Heads up

    Mauris massa. Vestibulum lacinia arcu eget nulla.

.. separator: 6

.. code-block:: json

    { "k": "v" }
.. note::
    First line.
    Second line.
Paragraph immediately without blank line
.. admonition:: Warning

    Lorem ipsum dolor sit amet, consectetur adipiscing elit.
Fusce nec tellus sed augue semper porta.
.. image:: /images/y.png
    :width: 120px
    :width: 240px
    :align: sideways

.. separator: 4

.. figure:: /images/fig_76.png
    :align: center
    :width: 480px

    Performance case.
.. figure:: /images/fig_17.png
    :align: right
    :width: 240px

    Sample caption.
.. code-block:: python

    print('hello')
.. figure:: /images/fig_52.png
    :align: right
    :width: 75%

    Test only.
.. figure:: /images/x.png
    :width: 200px
  Caption has wrong indent

.. separator: 6

.. invalid-directive::
    option1: value
   bad_indent_option: oops

    Body text but options are malformed.

.. separator: 8

.. figure:: /images/x.png
    :width: 200px
  Caption has wrong indent
.. note::

    Mauris massa. Vestibulum lacinia arcu eget nulla.
Lorem ipsum dolor sit amet, consectetur adipiscing elit.
.. code-block:: json

    { "k": "v" }
.. note::
    First line.
    Second line.
Paragraph immediately without blank line
.. code-block:: 
    :unknown-opt: foo
    :width 240px
    :align=left
    :alt: sample

    Content with misconfigured options.
.. invalid-directive::
    option1: value
   bad_indent_option: oops

    Body text but options are malformed.
.. figure:: /images/fig_98.png
    :align: left
    :width: 480px

    Performance case.
.. code-block:: json

    { "k": "v" }
.. admonition:: Note

    Lorem ipsum dolor sit amet, consectetur adipiscing elit.
Vestibulum ante ipsum primis in faucibus orci luctus et ultrices.
Curabitur sodales ligula in libero.
.. code-block:: python
print('no indent under code-block')
.. admonition:: Note

    Duis sagittis ipsum. Praesent mauris.
Mauris massa. Vestibulum lacinia arcu eget nulla.
.. code-block:: rust

    fn main() { println!("hello"); }
.. image:: /images/x.png
    :unknown-opt: foo
    :width 240px
    :align=left
    :alt: sample

    Content with misconfigured options.

.. separator: 4

.. figure:: /images/fig_50.png
    :align: center
    :width: 480px

    Test only.

.. separator: 7

.. code-block:: /images/x.png
    :unknown-opt: foo
    :width 240px
    :align=left
    :alt: sample

    Content with misconfigured options.

.. separator: 7

.. code-block:: yaml

    key: value

.. separator: 1

.. no_such::
    option1: value
   bad_indent_option: oops

    Body text but options are malformed.
.. figure:: /images/fig_19.png
    :align: right
    :width: 50%

    Test only.
.. code-block:: json

    { "k": "v" }
.. code-block:: toml

    a = 1
b = 2

.. separator: 6

.. note::

    Fusce nec tellus sed augue semper porta.
.. image:: /images/example_2.png
    :alt: diagram
    :align: left
    :width: 240px
.. note::

    Lorem ipsum dolor sit amet, consectetur adipiscing elit.
Curabitur sodales ligula in libero.
.. admonition:: Important

    Integer nec odio. Praesent libero. Sed cursus ante dapibus diam.
Integer nec odio. Praesent libero. Sed cursus ante dapibus diam.
.. figure:: /images/fig_56.png
    :align: center
    :width: 480px

    Caption with :code:`inline`.
.. image:: /images/example_6.png
    :alt: diagram
    :align: left
    :width: 75%

.. separator: 6

.. figure:: /images/fig_41.png
    :align: left
    :width: 480px

    Demo figure.
.. figure:: /images/fig_15.png
    :align: center
