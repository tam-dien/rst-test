.. file-id: 2558
.. generated: 2025-11-06T03:45:01.461775Z

Directive Stress Suite
======================

.. no_such::
    option1: value
   bad_indent_option: oops

    Body text but options are malformed.

.. separator: 4

.. note::

    Lorem ipsum dolor sit amet, consectetur adipiscing elit.
Duis sagittis ipsum. Praesent mauris.
.. no_such::
    option1: value
   bad_indent_option: oops

    Body text but options are malformed.

.. separator: 3

.. note::

    Mauris massa. Vestibulum lacinia arcu eget nulla.
Curabitur sodales ligula in libero.
.. code-block:: python

    print('hello')

.. separator: 1

.. note::

    Duis sagittis ipsum. Praesent mauris.
Lorem ipsum dolor sit amet, consectetur adipiscing elit.
Curabitur sodales ligula in libero.

.. separator: 2

.. code-block:: toml

    a = 1
b = 2
.. XXX::
    option1: value
   bad_indent_option: oops

    Body text but options are malformed.
.. XXX::
    option1: value
   bad_indent_option: oops

    Body text but options are malformed.
.. ???::
    option1: value
   bad_indent_option: oops

    Body text but options are malformed.
.. code-block:: python
print('no indent under code-block')

.. separator: 4

.. figure:: /images/fig_12.png
    :align: left
    :width: 120px

    Test only.
.. image:: /images/example_1.png
    :alt: example
    :align: center
    :width: 50%
.. figure:: /images/x.png
    :width: 200px
  Caption has wrong indent
.. bad123::
    option1: value
   bad_indent_option: oops

    Body text but options are malformed.
.. figure:: /images/fig_39.png
    :align: center
    :width: 50%

    Test only.
.. image:: /images/example_3.png
    :alt: figure
    :align: center
    :width: 120px
.. figure:: /images/fig_28.png
    :align: center
    :width: 50%

    Demo figure.
.. figure:: /images/x.png
    :width: 200px
  Caption has wrong indent
.. code-block:: python

    print('hello')
.. code-block:: python
print('no indent under code-block')
.. admonition:: Important

    Lorem ipsum dolor sit amet, consectetur adipiscing elit.
Curabitur sodales ligula in libero.
Mauris massa. Vestibulum lacinia arcu eget nulla.
.. admonition:: Heads up

    Duis sagittis ipsum. Praesent mauris.
Vestibulum ante ipsum primis in faucibus orci luctus et ultrices.
.. code-block:: json

    { "k": "v" }
.. note::

    Integer nec odio. Praesent libero. Sed cursus ante dapibus diam.
Integer nec odio. Praesent libero. Sed cursus ante dapibus diam.

.. separator: 5

.. image:: /images/example_5.png
    :alt: diagram
    :align: center
    :width: 120px
.. code-block:: python
print('no indent under code-block')
.. invalid-directive::
    option1: value
   bad_indent_option: oops

    Body text but options are malformed.
.. code-block:: python
print('no indent under code-block')
.. admonition:: 
    :unknown-opt: foo
    :width 240px
    :align=left
    :alt: sample

    Content with misconfigured options.

.. separator: 10

.. note::

    Nulla quis sem at nibh elementum imperdiet.

.. separator: 1

.. image:: /images/y.png
    :width: 120px
    :width: 240px
    :align: sideways
.. note::

    Integer nec odio. Praesent libero. Sed cursus ante dapibus diam.
Mauris massa. Vestibulum lacinia arcu eget nulla.
Nulla quis sem at nibh elementum imperdiet.
.. image:: /images/y.png
    :width: 120px
    :width: 240px
    :align: sideways

.. separator: 9

.. figure:: /images/fig_93.png
    :align: center
    :width: 480px

    Performance case.
.. code-block:: yaml

    key: value
.. image:: /images/x.png
    :unknown-opt: foo
    :width 240px
    :align=left
    :alt: sample

    Content with misconfigured options.
.. image:: /images/y.png
    :width: 120px
    :width: 240px
    :align: sideways
.. admonition:: Warning

    Nulla quis sem at nibh elementum imperdiet.
.. admonition:: FYI

    Integer nec odio. Praesent libero. Sed cursus ante dapibus diam.

.. separator: 2

.. image:: /images/example_6.png
