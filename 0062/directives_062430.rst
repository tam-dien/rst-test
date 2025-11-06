.. file-id: 62430
.. generated: 2025-11-06T03:45:12.855583Z

Directive Stress Suite
======================

.. figure:: /images/x.png
    :width: 200px
  Caption has wrong indent
.. figure:: /images/fig_78.png
    :align: left
    :width: 50%

    Caption with :code:`inline`.

.. separator: 5

.. code-block:: python
print('no indent under code-block')
.. code-block:: yaml

    key: value
.. code-block:: rust

    fn main() { println!("hello"); }
.. admonition:: FYI

    Curabitur sodales ligula in libero.
Duis sagittis ipsum. Praesent mauris.
.. code-block:: python
print('no indent under code-block')
.. code-block:: text

    console.log("hello")
.. code-block:: toml

    a = 1
b = 2
.. code-block:: toml

    a = 1
b = 2
.. image:: 
    :unknown-opt: foo
    :width 240px
    :align=left
    :alt: sample

    Content with misconfigured options.
.. figure:: /images/x.png
    :width: 200px
  Caption has wrong indent
.. figure:: /images/fig_48.png
    :align: right
    :width: 480px

    Test only.

.. separator: 3

.. code-block:: python

    print('hello')
.. image:: /images/example_4.png
    :alt: example
    :align: left
    :width: 120px
.. admonition:: FYI

    Vestibulum ante ipsum primis in faucibus orci luctus et ultrices.
Mauris massa. Vestibulum lacinia arcu eget nulla.

.. separator: 9

.. note::

    Nulla quis sem at nibh elementum imperdiet.
Mauris massa. Vestibulum lacinia arcu eget nulla.
.. admonition:: Note

    Integer nec odio. Praesent libero. Sed cursus ante dapibus diam.
Integer nec odio. Praesent libero. Sed cursus ante dapibus diam.
Duis sagittis ipsum. Praesent mauris.

.. separator: 10

.. admonition:: FYI

    Vestibulum ante ipsum primis in faucibus orci luctus et ultrices.
Mauris massa. Vestibulum lacinia arcu eget nulla.
Integer nec odio. Praesent libero. Sed cursus ante dapibus diam.
.. note::

    Integer nec odio. Praesent libero. Sed cursus ante dapibus diam.
Mauris massa. Vestibulum lacinia arcu eget nulla.
Lorem ipsum dolor sit amet, consectetur adipiscing elit.
.. figure:: /images/fig_86.png
    :align: left
    :width: 120px

    Caption with :code:`inline`.

.. separator: 6

.. figure:: /images/x.png
    :width: 200px
  Caption has wrong indent
.. admonition:: Note

    Fusce nec tellus sed augue semper porta.

.. separator: 10

.. admonition:: FYI

    Fusce nec tellus sed augue semper porta.
Lorem ipsum dolor sit amet, consectetur adipiscing elit.
Fusce nec tellus sed augue semper porta.
.. admonition:: Warning

    Curabitur sodales ligula in libero.
.. image:: 
    :unknown-opt: foo
    :width 240px
    :align=left
    :alt: sample

    Content with misconfigured options.
.. note::

    Duis sagittis ipsum. Praesent mauris.
.. image:: /images/example_6.png
    :alt: diagram
    :align: right
    :width: 480px

.. separator: 7

.. image:: /images/example_3.png
    :alt: example
    :align: right
    :width: 480px
.. figure:: /images/fig_70.png
    :align: left
    :width: 480px

    Test only.

.. separator: 1

.. image:: /images/y.png
    :width: 120px
    :width: 240px
    :align: sideways
.. note::

    Mauris massa. Vestibulum lacinia arcu eget nulla.
Lorem ipsum dolor sit amet, consectetur adipiscing elit.
Vestibulum ante ipsum primis in faucibus orci luctus et ultrices.
.. bad123::
    option1: value
   bad_indent_option: oops

    Body text but options are malformed.
.. invalid-directive::
    option1: value
   bad_indent_option: oops

    Body text but options are malformed.
.. figure:: /images/fig_32.png
    :align: center
    :width: 480px

    Sample caption.
.. admonition:: 
    :unknown-opt: foo
    :width 240px
    :align=left
    :alt: sample

    Content with misconfigured options.
.. admonition:: Note

    Fusce nec tellus sed augue semper porta.
.. code-block:: 
    :unknown-opt: foo
    :width 240px
    :align=left
    :alt: sample

    Content with misconfigured options.

.. separator: 7

.. image:: /images/example_3.png
    :alt: diagram
    :align: center
    :width: 480px
.. code-block:: python
    :unknown-opt: foo
