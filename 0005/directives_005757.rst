.. file-id: 5757
.. generated: 2025-11-06T03:45:02.001992Z

Directive Stress Suite
======================

.. code-block:: toml

    a = 1
b = 2

.. separator: 3

.. figure:: /images/x.png
    :width: 200px
  Caption has wrong indent
.. XXX::
    option1: value
   bad_indent_option: oops

    Body text but options are malformed.
.. note::

    Mauris massa. Vestibulum lacinia arcu eget nulla.
Mauris massa. Vestibulum lacinia arcu eget nulla.

.. separator: 8

.. no_such::
    option1: value
   bad_indent_option: oops

    Body text but options are malformed.
.. code-block:: toml

    a = 1
b = 2
.. image:: /images/y.png
    :width: 120px
    :width: 240px
    :align: sideways
.. image:: /images/example_4.png
    :alt: diagram
    :align: left
    :width: 120px
.. bad123::
    option1: value
   bad_indent_option: oops

    Body text but options are malformed.
.. figure:: /images/x.png
    :width: 200px
  Caption has wrong indent
.. image:: /images/example_4.png
    :alt: example
    :align: right
    :width: 240px
.. code-block:: python
print('no indent under code-block')

.. separator: 10

.. image:: /images/example_6.png
    :alt: example
    :align: right
    :width: 120px

.. separator: 9

.. code-block:: bash

    echo hello
.. no_such::
    option1: value
   bad_indent_option: oops

    Body text but options are malformed.
.. invalid-directive::
    option1: value
   bad_indent_option: oops

    Body text but options are malformed.
.. figure:: /images/fig_45.png
    :align: center
    :width: 240px

    Performance case.

.. separator: 8

.. admonition:: Important

    Fusce nec tellus sed augue semper porta.
Mauris massa. Vestibulum lacinia arcu eget nulla.
Fusce nec tellus sed augue semper porta.
.. note::

    Mauris massa. Vestibulum lacinia arcu eget nulla.
Lorem ipsum dolor sit amet, consectetur adipiscing elit.
Nulla quis sem at nibh elementum imperdiet.
.. code-block:: python

    print('hello')
.. note::

    Nulla quis sem at nibh elementum imperdiet.
Vestibulum ante ipsum primis in faucibus orci luctus et ultrices.
Duis sagittis ipsum. Praesent mauris.
.. note::

    Mauris massa. Vestibulum lacinia arcu eget nulla.
Duis sagittis ipsum. Praesent mauris.
.. invalid-directive::
    option1: value
   bad_indent_option: oops

    Body text but options are malformed.
.. code-block:: python
print('no indent under code-block')
.. note::

    Lorem ipsum dolor sit amet, consectetur adipiscing elit.
.. admonition:: Warning

    Curabitur sodales ligula in libero.
Curabitur sodales ligula in libero.
Mauris massa. Vestibulum lacinia arcu eget nulla.

.. separator: 10

.. code-block:: toml

    a = 1
b = 2
.. note::

    Mauris massa. Vestibulum lacinia arcu eget nulla.
Integer nec odio. Praesent libero. Sed cursus ante dapibus diam.
.. image:: /images/example_2.png
    :alt: figure
    :align: left
    :width: 240px
.. note::

    Lorem ipsum dolor sit amet, consectetur adipiscing elit.
Fusce nec tellus sed augue semper porta.
Lorem ipsum dolor sit amet, consectetur adipiscing elit.
.. admonition:: FYI

    Integer nec odio. Praesent libero. Sed cursus ante dapibus diam.
Fusce nec tellus sed augue semper porta.
Fusce nec tellus sed augue semper porta.
.. XXX::
    option1: value
   bad_indent_option: oops

    Body text but options are malformed.
.. figure:: /images/fig_76.png
    :align: left
    :width: 480px

    Sample caption.
.. figure:: /images/fig_78.png
    :align: right
    :width: 240px

    Demo figure.

.. separator: 6

.. figure:: /images/fig_85.png
    :align: right
    :width: 480px

    Caption with :code:`inline`.

.. separator: 4

.. admonition:: FYI

    Curabitur sodales ligula in libero.
Duis sagittis ipsum. Praesent mauris.
.. figure:: /images/fig_15.png
    :align: right
    :width: 50%

    Demo figure.
.. admonition:: python
    :unknown-opt: foo
    :width 240px
    :align=left
    :alt: sample

    Content with misconfigured options.
.. code-block:: python

    print('hello')

.. separator: 6

